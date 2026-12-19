<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ywz117bxn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ywz117bxn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:menu-unfold" /></template>
