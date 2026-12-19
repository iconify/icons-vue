<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tx-6czbui.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tx-6czbui"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-letter-j" /></template>
