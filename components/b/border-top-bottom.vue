<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ftjx-rf5r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ftjx-rf5r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:border-top-bottom" /></template>
