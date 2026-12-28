<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n79--wbec.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n79--wbec"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:tree-palm" /></template>
