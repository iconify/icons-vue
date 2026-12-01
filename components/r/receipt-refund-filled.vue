<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/it2eqdbdo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="it2eqdbdo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:receipt-refund-filled" /></template>
