<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gk7o5gb8r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gk7o5gb8r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:align-horizontal-justify-start-solid" /></template>
