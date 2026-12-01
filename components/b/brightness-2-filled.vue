<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yzo6olb5t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yzo6olb5t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:brightness-2-filled" /></template>
