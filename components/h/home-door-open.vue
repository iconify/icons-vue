<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r018onb6u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r018onb6u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:home-door-open" /></template>
