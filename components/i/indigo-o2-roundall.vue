<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cgdf4uk0s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cgdf4uk0s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:indigo-o2-roundall" /></template>
