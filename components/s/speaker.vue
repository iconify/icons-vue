<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xsy1t8r1z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xsy1t8r1z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:speaker" /></template>
