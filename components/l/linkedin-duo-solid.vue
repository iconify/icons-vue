<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hf33-dbat.css';
import '../../css/b/b7bvyhbnh.css';
import '../../css/b/bpkqkccnr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hf33-dbat"/><path class="b7bvyhbnh"/><path class="bpkqkccnr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:linkedin-duo-solid" /></template>
