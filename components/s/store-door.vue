<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/grg-xgt4u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="grg-xgt4u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:store-door" /></template>
