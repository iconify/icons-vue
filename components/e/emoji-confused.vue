<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ovj1-ybvi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ovj1-ybvi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:emoji-confused" /></template>
