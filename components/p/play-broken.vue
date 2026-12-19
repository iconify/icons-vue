<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/aqtybxu7r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="aqtybxu7r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:play-broken" /></template>
