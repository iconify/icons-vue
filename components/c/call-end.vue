<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/ttzskybbg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ttzskybbg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:call-end" /></template>
