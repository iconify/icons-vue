<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jx6pz-ejl.css';
import '../../css/s/sr19grb9y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jx6pz-ejl"/><path class="sr19grb9y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:thumb-reaction-dislike-contrast" /></template>
