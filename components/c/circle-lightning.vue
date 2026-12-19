<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v5v8dd1ge.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v5v8dd1ge"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-lightning" /></template>
