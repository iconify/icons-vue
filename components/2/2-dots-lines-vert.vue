<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tw7yk-jfh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tw7yk-jfh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:2-dots-lines-vert" /></template>
