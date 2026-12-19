<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hmeo-hbnb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hmeo-hbnb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-parking" /></template>
