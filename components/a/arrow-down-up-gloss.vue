<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/txfr11b_b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="txfr11b_b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:arrow-down-up-gloss" /></template>
