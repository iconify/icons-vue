<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n7bescb2v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n7bescb2v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rotate-ccw-3" /></template>
