<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z91knl7um.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z91knl7um"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-arrow-out-up-left-s" /></template>
