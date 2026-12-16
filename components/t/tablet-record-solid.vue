<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q_ezhk_uh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q_ezhk_uh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:tablet-record-solid" /></template>
