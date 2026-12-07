<template>
  <div class="text-center py-8">
    <div class="w-16 h-16 bg-green-100 rounded-full flex items-center justify-center mx-auto mb-4">
      <svg class="w-8 h-8 text-green-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
      </svg>
    </div>
    
    <h2 class="text-2xl font-bold text-gray-900 mb-2">Order Confirmed!</h2>
    <p class="text-gray-600 mb-4">
      Thank you for your order. Your order number is 
      <strong class="text-[#155DA5]">{{ props.order ? formatOrderNumber(props.order.id, props.order.order_number) : '' }}</strong>
    </p>
    
    <div class="bg-gray-50 rounded-xl p-6 max-w-md mx-auto mb-6">
      <h3 class="text-lg font-semibold text-gray-900 mb-4">Order Details</h3>
      
      <div class="space-y-3 text-left">
        <div class="flex justify-between">
          <span class="text-gray-600">Order Number:</span>
          <span class="font-medium text-gray-900">{{ props.order ? formatOrderNumber(props.order.id, props.order.order_number) : '' }}</span>
        </div>
        <div class="flex justify-between">
          <span class="text-gray-600">Payment Method:</span>
          <span class="font-medium text-gray-900 capitalize">
            {{ getPaymentMethodDisplay(props.order?.payment_method) }}
          </span>
        </div>
        <div class="flex justify-between">
          <span class="text-gray-600">Delivery:</span>
          <span class="font-medium text-gray-900 capitalize">
            {{ props.order?.delivery_method || 'Standard' }}
          </span>
        </div>
        <div class="flex justify-between">
          <span class="text-gray-600">Total Amount:</span>
          <span class="font-medium text-gray-900">
            Ksh {{ props.order?.total?.toLocaleString() }}
          </span>
        </div>
        <div v-if="props.order?.mpesa_receipt" class="flex justify-between">
          <span class="text-gray-600">M-Pesa Receipt:</span>
          <span class="font-medium text-gray-900">{{ props.order.mpesa_receipt }}</span>
        </div>
      </div>
    </div>

    <div class="mb-8 p-4 bg-blue-50 rounded-xl max-w-md mx-auto">
      <h4 class="font-semibold text-blue-900 mb-2">What's Next?</h4>
      <p class="text-blue-700 text-sm">
        {{ getConfirmationMessage() }}
      </p>
    </div>
    
    <div class="flex flex-col sm:flex-row gap-4 justify-center">
      <button
        @click="downloadReceipt"
        :disabled="receiptLoading"
        class="flex items-center justify-center space-x-2 px-6 py-3 bg-[#155DA5] text-white rounded-xl hover:bg-[#0C3970] transition-colors font-medium disabled:cursor-wait disabled:opacity-70"
      >
        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 10v6m0 0l-3-3m3 3l3-3m2 8H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"/>
        </svg>
        <span>{{ receiptLoading ? 'Preparing PDF...' : 'Download PDF Receipt' }}</span>
      </button>
      <button
        @click="$emit('continue-shopping')"
        class="px-6 py-3 bg-[#FF8500] text-white rounded-lg hover:bg-orange-700 transition-colors font-medium"
      >
        Continue Shopping
      </button>
      <button
        @click="$emit('view-orders')"
        class="px-6 py-3 border border-gray-300 text-gray-700 rounded-xl hover:bg-gray-50 transition-colors font-medium"
      >
        View My Orders
      </button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import type { Order } from '../../services/api';
import type { Address } from '../../types/checkout';
import type { CartItem } from '../../store/cart';
import { formatOrderNumber } from '../../utils/orderNumber';

interface Props {
  order: (Order & { payment_method?: string; delivery_method?: string; receipt_items?: CartItem[] }) | null;
  address?: Address | null;
  cartItems: CartItem[];
}

// Keep emits typing without assigning to a variable
defineEmits<{
  (e: 'continue-shopping'): void;
  (e: 'view-orders'): void;
}>();

const props = defineProps<Props>();
const receiptLoading = ref(false);

const getPaymentMethodDisplay = (method: string | undefined) => {
  if (method === 'mpesa') return 'M-Pesa';
  if (method === 'cash') return 'Cash on Delivery';
  return method || 'Cash';
};

const getConfirmationMessage = () => {
  const paymentMethod = props.order?.payment_method;
  const deliveryMethod = props.order?.delivery_method;
  
  if (paymentMethod === 'mpesa') {
    return 'Your M-Pesa payment has been processed successfully. You will receive an SMS confirmation shortly.';
  } else {
    if (deliveryMethod === 'pickup') {
      return 'Please bring your order confirmation when collecting your items. Our store hours are Monday-Friday, 9AM-6PM.';
    } else {
      return 'Please have the exact amount ready for the delivery person. Delivery typically takes 1-2 business days.';
    }
  }
};

function loadLogoDataUrl(): Promise<string> {
  return new Promise((resolve, reject) => {
    const image = new Image();
    image.onload = () => {
      const canvas = document.createElement('canvas');
      canvas.width = image.naturalWidth;
      canvas.height = image.naturalHeight;
      const context = canvas.getContext('2d');
      if (!context) return reject(new Error('Could not prepare the store logo.'));
      context.drawImage(image, 0, 0);
      resolve(canvas.toDataURL('image/png'));
    };
    image.onerror = () => reject(new Error('Could not load the store logo.'));
    image.src = '/Kisaku_Supply_Agencies_Logo-removebg-preview.png';
  });
}

const downloadReceipt = async () => {
  if (!props.order) return;
  receiptLoading.value = true;
  try {
    const [{ jsPDF }, { default: QRCode }] = await Promise.all([
      import('jspdf'),
      import('qrcode'),
    ]);
    const order = props.order;
    const orderNumber = formatOrderNumber(order.id, order.order_number);
    const verifyUrl = `${window.location.origin}/track-order?order=${encodeURIComponent(order.id)}`;
    const recipientName = props.address?.name || order.delivery_address?.name || order.user?.name || '';
    const recipientEmail = props.address?.email || order.delivery_address?.email || order.user?.email || '';
    const recipientPhone = props.address?.phone || order.delivery_address?.phone || '';
    const streetAddress = props.address?.address || order.delivery_address?.street || '';
    const city = props.address?.city || order.delivery_address?.city || '';
    const paymentPhone = order.phone_number && order.phone_number !== recipientPhone ? order.phone_number : '';
    const [logo, qrCode] = await Promise.all([
      loadLogoDataUrl(),
      QRCode.toDataURL(verifyUrl, { errorCorrectionLevel: 'H', margin: 2, width: 240, color: { dark: '#102A43', light: '#FFFFFF' } }),
    ]);
    const pdf = new jsPDF({ unit: 'mm', format: 'a4' });
    const pageWidth = pdf.internal.pageSize.getWidth();
    const pageHeight = pdf.internal.pageSize.getHeight();
    const margin = 18;
    const formatMoney = (amount: number) => `KSh ${Number(amount || 0).toLocaleString('en-KE')}`;
    const date = new Date(order.created_at).toLocaleString('en-KE', {
      year: 'numeric', month: 'short', day: 'numeric', hour: '2-digit', minute: '2-digit',
    });

    type RGB = [number, number, number];
    const navy: RGB = [12, 57, 112];
    const blue: RGB = [21, 93, 165];
    const orange: RGB = [255, 133, 0];
    const muted: RGB = [100, 116, 139];
    const ink: RGB = [16, 42, 67];
    const setTextColor = (color: RGB) => pdf.setTextColor(...color);
    const setFillColor = (color: RGB) => pdf.setFillColor(...color);

    // High contrast masthead and a compact order identifier establish a clear hierarchy.
    setFillColor(navy);
    pdf.rect(0, 0, pageWidth, 44, 'F');
    const logoSize = pdf.getImageProperties(logo);
    const logoWidth = 36;
    const logoHeight = Math.min(22, logoWidth * logoSize.height / logoSize.width);
    pdf.setFillColor(255, 255, 255);
    pdf.roundedRect(margin, 9, 42, 26, 2, 2, 'F');
    pdf.addImage(logo, 'PNG', margin + 3, 9 + (26 - logoHeight) / 2, logoWidth, logoHeight, undefined, 'FAST');
    pdf.setFont('helvetica', 'bold');
    pdf.setFontSize(8);
    pdf.setTextColor(224, 237, 250);
    pdf.text('KISAKU SUPPLY AGENCIES', 68, 13);
    pdf.setFontSize(19);
    pdf.setTextColor(255, 255, 255);
    pdf.text('Order receipt', 68, 24);
    pdf.setFont('helvetica', 'normal');
    pdf.setFontSize(9);
    pdf.setTextColor(224, 237, 250);
    pdf.text('Your purchase details, all in one place', 68, 31);
    pdf.setDrawColor(...orange);
    pdf.setLineWidth(1.3);
    pdf.line(68, 36, 107, 36);
    pdf.setFont('helvetica', 'bold');
    pdf.setFontSize(8);
    pdf.setTextColor(224, 237, 250);
    pdf.text('ORDER NUMBER', pageWidth - margin, 13, { align: 'right' });
    pdf.setFontSize(14);
    pdf.setTextColor(255, 255, 255);
    pdf.text(orderNumber, pageWidth - margin, 22, { align: 'right' });
    pdf.setFont('helvetica', 'normal');
    pdf.setFontSize(8);
    pdf.setTextColor(224, 237, 250);
    pdf.text('Keep this receipt for your records', pageWidth - margin, 31, { align: 'right' });

    // Order metadata is separated from the customer and delivery information below.
    const metadataY = 53;
    const metadata = [
      { label: 'ORDER DATE', value: date, x: margin, width: 68 },
      { label: 'PAYMENT METHOD', value: getPaymentMethodDisplay(order.payment_method), x: 91, width: 52 },
      { label: 'ORDER STATUS', value: order.status.replace(/\b\w/g, (char) => char.toUpperCase()), x: 153, width: 41 },
    ];
    for (const cell of metadata) {
      pdf.setFont('helvetica', 'bold');
      pdf.setFontSize(7);
      setTextColor(muted);
      pdf.text(cell.label, cell.x, metadataY);
      pdf.setFontSize(9);
      setTextColor(ink);
      pdf.text(pdf.splitTextToSize(cell.value, cell.width).slice(0, 2), cell.x, metadataY + 6);
    }
    pdf.setDrawColor(225, 232, 240);
    pdf.setLineWidth(0.25);
    pdf.line(margin, 66, pageWidth - margin, 66);

    const panelGap = 8;
    const panelWidth = (pageWidth - margin * 2 - panelGap) / 2;
    const panelY = 72;
    const drawPanel = (title: string, x: number, rows: Array<{ label: string; value: string }>) => {
      const textWidth = panelWidth - 12;
      let panelHeight = 12;
      const preparedRows = rows.filter((row) => row.value.trim()).map((row) => {
        pdf.setFont('helvetica', 'normal');
        pdf.setFontSize(7.2);
        const lines = pdf.splitTextToSize(`${row.label}: ${row.value}`, textWidth);
        const rowHeight = Math.max(4.2, lines.length * 3.2 + 1);
        panelHeight += rowHeight;
        return { lines, rowHeight };
      });
      panelHeight += 3;
      pdf.setFillColor(250, 252, 254);
      pdf.setDrawColor(225, 232, 240);
      pdf.setLineWidth(0.3);
      pdf.roundedRect(x, panelY, panelWidth, panelHeight, 2, 2, 'FD');
      pdf.setFont('helvetica', 'bold');
      pdf.setFontSize(9);
      setTextColor(blue);
      pdf.text(title.toUpperCase(), x + 6, panelY + 8);
      let rowY = panelY + 14;
      for (const row of preparedRows) {
        pdf.setFont('helvetica', 'normal');
        pdf.setFontSize(7.2);
        setTextColor(ink);
        pdf.text(row.lines, x + 6, rowY);
        rowY += row.rowHeight;
      }
      return panelHeight;
    };
    const leftPanelHeight = drawPanel('Order & payment', margin, [
      { label: 'Payment', value: getPaymentMethodDisplay(order.payment_method) },
      { label: 'Delivery option', value: order.delivery_method === 'pickup' ? 'Shop pickup' : 'Home delivery' },
      { label: 'M-Pesa reference', value: order.mpesa_receipt || '' },
      { label: 'Payment phone', value: paymentPhone },
    ]);
    const rightPanelHeight = drawPanel('Customer & delivery', margin + panelWidth + panelGap, [
      { label: 'Recipient', value: recipientName },
      { label: 'Street / building / landmark', value: streetAddress },
      { label: 'City or town', value: city },
      { label: 'Phone', value: recipientPhone },
      { label: 'Email', value: recipientEmail },
    ]);
    let y = panelY + Math.max(leftPanelHeight, rightPanelHeight) + 9;

    const drawTableHeader = (headerY: number) => {
      pdf.setFillColor(240, 246, 252);
      pdf.roundedRect(margin, headerY, pageWidth - margin * 2, 10, 2, 2, 'F');
      pdf.setFont('helvetica', 'bold');
      pdf.setFontSize(7.5);
      setTextColor(blue);
      pdf.text('ITEM', margin + 4, headerY + 6.5);
      pdf.text('QTY', 127, headerY + 6.5, { align: 'center' });
      pdf.text('UNIT PRICE', 158, headerY + 6.5, { align: 'right' });
      pdf.text('AMOUNT', pageWidth - margin - 4, headerY + 6.5, { align: 'right' });
    };
    pdf.setFont('helvetica', 'bold');
    pdf.setFontSize(11);
    setTextColor(navy);
    pdf.text('Items purchased', margin, y - 3);
    drawTableHeader(y);
    y += 16;
    const receiptCartItems = order.receipt_items?.length ? order.receipt_items : props.cartItems;
    const cartItemById = new Map(receiptCartItems.map((item) => [item.id, item]));
    const items = order.order_items?.length
      ? order.order_items.map((item) => {
        const cartItem = cartItemById.get(item.product_id);
        return {
          name: item.product?.name || cartItem?.name || `Product ${item.product_id}`,
          quantity: item.quantity,
          price: Number.isFinite(Number(item.price)) ? Number(item.price) : cartItem?.price ?? 0,
        };
      })
      : receiptCartItems.map((item) => ({
        name: item.name || `Product ${item.id}`,
        quantity: item.quantity,
        price: item.price,
      }));
    if (!items.length) {
      pdf.setFontSize(9);
      setTextColor(muted);
      pdf.text('Item details are not available for this order.', margin + 4, y);
      y += 12;
    }
    const itemFontSize = Math.max(5.5, Math.min(7.5, (7.5 * 9) / Math.max(items.length, 9)));
    const minimumRowHeight = Math.min(5.4, 56 / Math.max(items.length, 1));
    for (const item of items) {
      pdf.setFont('helvetica', 'normal');
      pdf.setFontSize(itemFontSize);
      const nameLines = pdf.splitTextToSize(item.name || 'Order item', 88);
      const rowHeight = Math.max(minimumRowHeight, nameLines.length * itemFontSize * 0.36 + 0.9);
      pdf.setFont('helvetica', 'normal');
      pdf.setFontSize(itemFontSize);
      setTextColor(ink);
      pdf.text(nameLines, margin + 4, y);
      pdf.text(String(item.quantity), 127, y, { align: 'center' });
      pdf.text(formatMoney(item.price), 158, y, { align: 'right' });
      pdf.text(formatMoney(item.price * item.quantity), pageWidth - margin - 4, y, { align: 'right' });
      y += rowHeight;
      pdf.setDrawColor(235, 239, 244);
      pdf.setLineWidth(0.2);
      pdf.line(margin + 4, y - 2, pageWidth - margin - 4, y - 2);
    }

    // A fixed lower band keeps totals and verification together on this single page.
    const subtotal = items.reduce((total, item) => total + item.price * item.quantity, 0);
    const deliveryOrAdjustment = Number(order.total) - subtotal;
    const summaryX = 119;
    const summaryRight = pageWidth - margin - 4;
    pdf.setDrawColor(225, 232, 240);
    pdf.line(summaryX, 217, summaryRight, 217);
    let summaryY = 224;
    pdf.setFont('helvetica', 'normal');
    pdf.setFontSize(8.5);
    setTextColor(muted);
    pdf.text('Items subtotal', summaryX, summaryY);
    setTextColor(ink);
    pdf.text(formatMoney(subtotal), summaryRight, summaryY, { align: 'right' });
    summaryY += 7;
    setTextColor(muted);
    pdf.text(deliveryOrAdjustment >= 0 ? 'Delivery / other charges' : 'Discount / adjustment', summaryX, summaryY);
    setTextColor(ink);
    pdf.text(`${deliveryOrAdjustment < 0 ? '-' : ''}${formatMoney(Math.abs(deliveryOrAdjustment))}`, summaryRight, summaryY, { align: 'right' });
    pdf.setFillColor(21, 93, 165);
    pdf.roundedRect(summaryX - 3, 239, summaryRight - summaryX + 3, 14, 2, 2, 'F');
    pdf.setFont('helvetica', 'bold');
    pdf.setFontSize(10);
    pdf.setTextColor(255, 255, 255);
    pdf.text('ORDER TOTAL', summaryX + 2, 248);
    pdf.text(formatMoney(order.total), summaryRight - 2, 248, { align: 'right' });

    const finalQrY = 220;
    pdf.setDrawColor(225, 232, 240);
    pdf.setLineWidth(0.3);
    pdf.roundedRect(margin, finalQrY - 3, 88, 39, 2, 2, 'S');
    pdf.addImage(qrCode, 'PNG', margin + 3, finalQrY, 30, 30);
    pdf.setFont('helvetica', 'bold');
    pdf.setFontSize(7.5);
    setTextColor(blue);
    pdf.text('SCAN TO VERIFY', margin + 36, finalQrY + 8);
    pdf.setFont('helvetica', 'normal');
    pdf.setFontSize(6.5);
    setTextColor(muted);
    pdf.text(pdf.splitTextToSize('Opens this order in Kisaku. Sign in to view its status.', 47), margin + 36, finalQrY + 14);
    pdf.setDrawColor(255, 133, 0);
    pdf.setLineWidth(1.1);
    pdf.line(margin, pageHeight - 12, pageWidth - margin, pageHeight - 12);
    pdf.setFontSize(7.5);
    setTextColor(muted);
    pdf.text('Thank you for shopping with Kisaku Supply Agencies.', pageWidth / 2, pageHeight - 6, { align: 'center' });
    pdf.save(`kisaku-receipt-${orderNumber}.pdf`);
  } catch (error) {
    console.error('Failed to create receipt PDF:', error);
    alert('The PDF receipt could not be prepared. Please try again.');
  } finally {
    receiptLoading.value = false;
  }
};
</script>
