<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bdr_2dbox.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bdr_2dbox"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:nat" /></template>
