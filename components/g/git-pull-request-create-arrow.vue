<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wcds2jvar.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wcds2jvar"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:git-pull-request-create-arrow" /></template>
