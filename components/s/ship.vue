<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yhpk5gblw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yhpk5gblw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:ship" /></template>
