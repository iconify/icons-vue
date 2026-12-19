<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fycq7sn8o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fycq7sn8o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:home-user" /></template>
