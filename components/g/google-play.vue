<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vv19n5rqb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vv19n5rqb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:google-play" /></template>
