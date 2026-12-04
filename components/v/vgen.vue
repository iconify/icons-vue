<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x-5hm1bgo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x-5hm1bgo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:vgen" /></template>
