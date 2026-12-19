<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g_fvn5qxz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g_fvn5qxz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:spans" /></template>
