<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xfeialb3b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xfeialb3b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-wide-right-s" /></template>
