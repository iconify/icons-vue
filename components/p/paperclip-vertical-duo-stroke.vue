<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/myko9cb-d.css';
import '../../css/z/z6f3ps9tf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="myko9cb-d"/><path class="z6f3ps9tf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:paperclip-vertical-duo-stroke" /></template>
