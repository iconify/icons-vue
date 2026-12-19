<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nev5mepyu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nev5mepyu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:navigation" /></template>
