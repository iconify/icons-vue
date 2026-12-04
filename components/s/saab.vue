<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v_fywvbtj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":400,"height":90};
const content = `<path class="v_fywvbtj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:saab" /></template>
