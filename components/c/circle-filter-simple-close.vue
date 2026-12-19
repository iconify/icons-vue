<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jfeewgb5n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jfeewgb5n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-filter-simple-close" /></template>
