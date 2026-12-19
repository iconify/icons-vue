<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iz_o_7pmd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iz_o_7pmd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hammer-ai" /></template>
