<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x95000byy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x95000byy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:flash" /></template>
