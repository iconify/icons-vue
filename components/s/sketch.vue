<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jya1kmbul.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jya1kmbul"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="reicon:sketch" /></template>
