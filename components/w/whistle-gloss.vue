<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zls_c9mqq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zls_c9mqq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:whistle-gloss" /></template>
