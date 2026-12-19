<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hantvhxbu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hantvhxbu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:volume-mute-twotone" /></template>
