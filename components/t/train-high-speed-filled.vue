<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oxw12d7_p.css';
import '../../css/x/xmv672o5e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oxw12d7_p"/><path class="xmv672o5e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:train-high-speed-filled" /></template>
