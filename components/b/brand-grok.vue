<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r94iic8gj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r94iic8gj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:brand-grok" /></template>
