<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/to-5kdesz.css';
import '../../css/p/p_8w42_lk.css';
import '../../css/y/yv_t06s8u.css';
import '../../css/w/wxczmvvnm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="to-5kdesz"><path class="p_8w42_lk"/><path class="yv_t06s8u"/><path class="wxczmvvnm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:document-favorite" /></template>
