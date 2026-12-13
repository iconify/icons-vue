<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pjwhr_bhh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pjwhr_bhh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:umbrella" /></template>
