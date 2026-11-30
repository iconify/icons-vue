<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fey8bpb3x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fey8bpb3x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:clojure-logo-filled" /></template>
