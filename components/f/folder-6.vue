<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sx5wqlp4i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sx5wqlp4i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder-6" /></template>
