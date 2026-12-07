<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ol1y12b5p.css';
import '../../css/z/zub_qmb8m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ol1y12b5p"/><path class="zub_qmb8m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:baseball-filled" /></template>
