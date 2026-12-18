<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v24otgxhq.css';
import '../../css/n/nr3_d1tvt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v24otgxhq"/><path class="nr3_d1tvt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:discord-duo-stroke" /></template>
