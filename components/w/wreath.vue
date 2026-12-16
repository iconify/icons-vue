<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q_l53347i.css';
import '../../css/g/geycy00vi.css';
import '../../css/g/gu8rvobpd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q_l53347i wm-k"/><path class="geycy00vi wm-a"/><path class="gu8rvobpd wm-a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:wreath" /></template>
