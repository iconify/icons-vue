<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f02_04n_p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f02_04n_p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:traffic-sign-straight-right" /></template>
