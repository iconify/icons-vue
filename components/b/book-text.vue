<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lnlaz9mts.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lnlaz9mts"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:book-text" /></template>
