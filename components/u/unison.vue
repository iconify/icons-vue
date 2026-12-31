<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jzri_ac8v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="jzri_ac8v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:unison" /></template>
