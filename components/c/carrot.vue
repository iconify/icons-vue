<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kwk4n82cf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kwk4n82cf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:carrot" /></template>
