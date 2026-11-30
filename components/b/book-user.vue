<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/r0vgt4upi.css';
import '../../css/o/ot8yzyb7e.css';
import '../../css/o/ogahqnwjw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="r0vgt4upi"/><path class="ot8yzyb7e"/><path class="ogahqnwjw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:book-user" /></template>
