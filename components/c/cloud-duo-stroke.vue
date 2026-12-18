<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f09hpteui.css';
import '../../css/x/xsaqg7g3b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f09hpteui"/><path class="xsaqg7g3b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:cloud-duo-stroke" /></template>
