<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n6r44fb2d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n6r44fb2d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-circle-plus" /></template>
