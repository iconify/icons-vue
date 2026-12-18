<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hpy8gbn1u.css';
import '../../css/g/gwb16abyw.css';
import '../../css/v/vpoqw4b9b.css';
import '../../css/i/ie8q67rcu.css';
import '../../css/j/jm3cvyb9p.css';
import '../../css/s/sul8xtbfm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hpy8gbn1u"/><path class="gwb16abyw"/><path class="vpoqw4b9b"/><path class="ie8q67rcu"/><path class="jm3cvyb9p"/><path class="sul8xtbfm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:safe-3" /></template>
