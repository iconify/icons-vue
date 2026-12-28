<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gn6e61b-c.css';
import '../../css/k/kfu6t5n0o.css';
import '../../css/g/gjba8cbzj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gn6e61b-c"/><path clip-rule="evenodd" class="kfu6t5n0o"/><path class="gjba8cbzj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:calendar-day-last-filled" /></template>
