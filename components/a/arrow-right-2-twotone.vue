<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pz9u3cboa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pz9u3cboa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:arrow-right-2-twotone" /></template>
