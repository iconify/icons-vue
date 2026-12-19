<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c0rhroi6o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c0rhroi6o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-image-pencil-simple" /></template>
