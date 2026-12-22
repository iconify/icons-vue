<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qqb4oqo7s.css';
import '../../css/l/lwvlbx_qh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qqb4oqo7s"/><path class="lwvlbx_qh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:calendar-arrow-down-filled" /></template>
