<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n9t3h8itl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n9t3h8itl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:inbox-close" /></template>
