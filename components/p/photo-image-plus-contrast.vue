<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hlkvufbno.css';
import '../../css/r/rfey6abdt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hlkvufbno"/><path class="rfey6abdt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:photo-image-plus-contrast" /></template>
