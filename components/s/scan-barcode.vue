<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/ddjlw2b9o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ddjlw2b9o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="siunta:scan-barcode" /></template>
