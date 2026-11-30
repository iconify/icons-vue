<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rquyktb5o.css';
import '../../css/q/qe61bp5wb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rquyktb5o"/><path class="qe61bp5wb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:columns-2-plus-left-filled" /></template>
