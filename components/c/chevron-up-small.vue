<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/df85bh6pq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="df85bh6pq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:chevron-up-small" /></template>
