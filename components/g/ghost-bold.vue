<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b6yx4phcz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b6yx4phcz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:ghost-bold" /></template>
