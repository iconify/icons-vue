<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xsi6tvlto.css';
import '../../css/k/kp-k2nivq.css';
import '../../css/g/gjba8cbzj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xsi6tvlto"/><path clip-rule="evenodd" class="kp-k2nivq"/><path class="gjba8cbzj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:calendar-day-first-filled" /></template>
