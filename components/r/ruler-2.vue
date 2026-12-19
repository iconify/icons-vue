<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i6sjl3b7b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i6sjl3b7b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:ruler-2" /></template>
