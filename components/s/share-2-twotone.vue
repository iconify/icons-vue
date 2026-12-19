<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x9hxbko8q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x9hxbko8q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:share-2-twotone" /></template>
