<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h-9xywfqz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h-9xywfqz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-circle-number-6" /></template>
