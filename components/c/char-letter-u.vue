<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qfix2cblg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qfix2cblg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-letter-u" /></template>
