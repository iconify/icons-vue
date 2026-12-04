<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iff7qybys.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iff7qybys"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:prusa-core-plus-indx" /></template>
