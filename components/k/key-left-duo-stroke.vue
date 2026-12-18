<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bu075fbfs.css';
import '../../css/d/d_n2cs_bf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bu075fbfs"/><path class="d_n2cs_bf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:key-left-duo-stroke" /></template>
