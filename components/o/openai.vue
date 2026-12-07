<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dv-uk5lik.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dv-uk5lik"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="reicon:openai" /></template>
