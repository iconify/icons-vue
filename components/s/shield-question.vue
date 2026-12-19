<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jiv_mgr4i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jiv_mgr4i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shield-question" /></template>
