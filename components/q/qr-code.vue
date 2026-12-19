<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qr169_4wb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qr169_4wb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:qr-code" /></template>
