<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/by_i_5eqw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="by_i_5eqw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-wifi" /></template>
