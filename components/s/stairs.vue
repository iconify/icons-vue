<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/go2hy8wjc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="go2hy8wjc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:stairs" /></template>
