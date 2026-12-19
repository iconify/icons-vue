<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bnixhi1ly.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bnixhi1ly"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-left-s" /></template>
