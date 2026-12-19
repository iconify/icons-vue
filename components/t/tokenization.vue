<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/abii60bqp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="abii60bqp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:tokenization" /></template>
