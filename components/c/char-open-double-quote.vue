<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pfskb5big.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pfskb5big"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-open-double-quote" /></template>
