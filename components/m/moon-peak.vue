<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g0tfa0lxb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g0tfa0lxb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:moon-peak" /></template>
