<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fay3v002u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fay3v002u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:chevron-right-wide" /></template>
