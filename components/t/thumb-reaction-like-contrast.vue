<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ofnyp3-_r.css';
import '../../css/i/ix-d_rbfj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ofnyp3-_r"/><path class="ix-d_rbfj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:thumb-reaction-like-contrast" /></template>
