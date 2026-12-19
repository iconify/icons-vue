<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l1xlph2pe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l1xlph2pe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-line-double-right" /></template>
