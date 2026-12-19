<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h7qid4bqj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h7qid4bqj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:share" /></template>
