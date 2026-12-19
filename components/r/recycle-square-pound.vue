<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hpo_ftyzs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hpo_ftyzs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:recycle-square-pound" /></template>
