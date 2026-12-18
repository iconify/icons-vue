<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d0752acyy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d0752acyy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:file-02" /></template>
