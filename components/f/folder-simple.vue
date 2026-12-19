<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gydynobaq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gydynobaq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder-simple" /></template>
