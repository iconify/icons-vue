<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mv00tmboy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mv00tmboy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:sigma" /></template>
