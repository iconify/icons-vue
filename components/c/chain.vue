<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n63qn5hnh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n63qn5hnh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:chain" /></template>
