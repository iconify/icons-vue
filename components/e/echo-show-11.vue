<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l2nlmjxle.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l2nlmjxle"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:echo-show-11" /></template>
