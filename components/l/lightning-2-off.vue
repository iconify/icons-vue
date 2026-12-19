<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y9gvko_6o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y9gvko_6o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:lightning-2-off" /></template>
