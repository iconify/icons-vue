<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xzsm9mb7y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xzsm9mb7y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-arrow-up-corner" /></template>
