<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ymn8adchv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ymn8adchv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:recycle-circle-to-circle-2" /></template>
