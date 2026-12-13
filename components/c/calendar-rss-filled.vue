<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qhf7gtswu.css';
import '../../css/e/etci6mbvr.css';
import '../../css/q/qk2q5zbzh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qhf7gtswu"/><path class="etci6mbvr"/><path class="qk2q5zbzh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:calendar-rss-filled" /></template>
