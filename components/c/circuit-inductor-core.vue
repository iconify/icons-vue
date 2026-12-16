<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v_5802xxb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v_5802xxb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:circuit-inductor-core" /></template>
