<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rkysgceqk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rkysgceqk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:play" /></template>
