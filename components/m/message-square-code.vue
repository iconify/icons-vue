<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k22hndbrp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k22hndbrp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-square-code" /></template>
