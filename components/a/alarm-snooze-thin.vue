<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lwd89-b9d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="lwd89-b9d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:alarm-snooze-thin" /></template>
