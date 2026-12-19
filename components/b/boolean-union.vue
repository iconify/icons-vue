<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sllsj1fcb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sllsj1fcb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:boolean-union" /></template>
