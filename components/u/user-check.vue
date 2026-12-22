<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn5eo9bqs.css';
import '../../css/r/rbh0elbpt.css';
import '../../css/b/bmjlekbrq.css';
import '../../css/z/zy2qvwbqj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="rbh0elbpt"/><path class="bmjlekbrq"/><path class="zy2qvwbqj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:user-check" /></template>
