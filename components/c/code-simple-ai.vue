<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ii85doqdf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ii85doqdf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:code-simple-ai" /></template>
